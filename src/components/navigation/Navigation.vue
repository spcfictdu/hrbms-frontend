<template>
  <div class="primary pb-10 pt-md-5 pb-md-15">
    <v-container :class="{ 'xl-padding': $vuetify.breakpoint.xl }">
      <v-row no-gutters>
        <v-col
          cols="0"
          sm="0"
          md="2"
          lg="3"
          xl="4"
          class="d-none d-md-flex justify-start"
        >
          <!-- Shows only on medium and up breakpoints -->
          <div
            class="white--text d-none d-md-flex align-center w-full justify-start"
          >
            <v-avatar size="40">
              <img :src="institution.logo" />
            </v-avatar>
            <div class="ml-2 d-none d-lg-flex flex-column">
              <p class="text-subtitle-2 pa-0 ma-0">{{ institution.acronym }}</p>
              <p class="text-caption pa-0 ma-0">{{ institution.name }}</p>
            </div>
          </div>
        </v-col>

        <v-col
          cols="12"
          md="8"
          lg="7"
          xl="4"
          class="d-md-flex align-center justify-center"
        >
          <!-- Text variant -->
          <div
            class="d-none d-md-flex flex-row align-center primary justify-center"
          >
            <v-btn
              small
              :plain="!isActive(route)"
              :text="isActive(route)"
              elevation="0"
              class="white--text"
              v-for="(route, index) in routes"
              :key="'route' + index"
              @click="redirect(route)"
              >{{ route.name.toUpperCase() }}
            </v-btn>
          </div>

          <!-- Icon variant -->
          <div
            class="w-full d-flex d-md-none align-center justify-space-around mb-5 mt-2"
          >
            <div
              class="d-flex flex-column align-center justify-space-around"
              v-for="(route, index) in routes"
              :key="'routeIcon' + index"
            >
              <v-btn
                fab
                :outlined="!isActive(route)"
                x-small
                elevation="0"
                color="white"
                @click="redirect(route)"
              >
                <v-icon :color="!isActive(route) ? 'white' : 'primary'"
                  >{{ route.icon }}
                </v-icon>
              </v-btn>

              <p
                class="text-caption mb-0 mt-2 white--text text-center d-none d-sm-block"
              >
                {{ route.name }}
              </p>
            </div>

            <v-divider vertical class="white" />

            <div class="d-flex flex-column align-center justify-space-around">
              <v-btn
                fab
                x-small
                elevation="0"
                color="white"
                @click="passwordDialog = true"
              >
                <v-icon color="primary"> mdi-lock-reset</v-icon>
              </v-btn>
              <p class="text-caption mb-0 mt-2 white--text text-center">
                Password
              </p>
            </div>

            <div class="d-flex flex-column align-center justify-end">
              <v-btn
                fab
                x-small
                elevation="0"
                color="white"
                @click="handleLogout"
              >
                <v-icon color="primary"> mdi-logout-variant</v-icon>
              </v-btn>
              <p class="text-caption mb-0 mt-2 white--text text-center">
                Sign Out
              </p>
            </div>
          </div>
        </v-col>

        <v-col
          cols="0"
          sm="0"
          md="2"
          lg="2"
          xl="4"
          class="d-none d-md-flex justify-end"
        >
          <!-- Shows only on medium and up breakpoints -->
          <div class="w-full d-none d-md-flex align-center justify-end">
            <!-- <p
              class="text-subtitle-2 d-none d-lg-flex pa-0 ma-0 mr-2 white--text"
            >
              Sign out
            </p> -->
            <v-btn
              fab
              small
              elevation="0"
              color="white"
              class="mr-2"
              @click="passwordDialog = true"
            >
              <v-icon color="primary" size="20"> mdi-lock-reset</v-icon>
            </v-btn>
            <v-btn fab small elevation="0" color="white" @click="handleLogout">
              <v-icon color="primary" size="20"> mdi-logout-variant</v-icon>
            </v-btn>
          </div>
        </v-col>
      </v-row>
    </v-container>

    <UserPasswordDialog
      :opened="passwordDialog"
      :onClose="() => (passwordDialog = false)"
      :loading="getLoading('userPassword')"
      :meta="currentUserMeta"
      @onSubmit="handleSubmitPassword"
    />
  </div>
</template>

<script>
import { mapActions, mapGetters, mapMutations, mapState } from "vuex";
import { auth } from "@/utils/auth";
import UserPasswordDialog from "@/components/dialogs/UserPasswordDialog.vue";

export default {
  name: "Navigation",
  components: { UserPasswordDialog },
  data: () => ({
    institution: {
      name: "Systems Plus College Foundation",
      acronym: "SPCF",
      logo: require("@/assets/logos/SPCFLogo.png"),
    },

    activeButton: null,
    passwordDialog: false,
  }),
  computed: {
    ...mapState("cashier", ["sessions"]),
    ...mapGetters("cashier", ["getSession", "getLoading"]),

    activeRouteButton: function () {
      return this.activeButton
        ? this.activeButton
        : this.$route.meta.selectedMainNav;
    },
    routes() {
      return [
        {
          name: "Dashboard",
          route: "Dashboard",
          icon: "mdi-view-dashboard-outline",
          childRouteNames: [],
        },
        {
          name: "Transactions",
          route: "Transactions",
          icon: "mdi-clipboard-text-clock-outline",
          childRouteNames: [],
        },
        {
          name: "Guests",
          route: "Guests",
          icon: "mdi-account-multiple-outline",
          childRouteNames: [],
        },
        {
          name: "Hotel Rooms",
          route: this.isAdmin ? "Amenities" : "Occupied Rooms",
          icon: "mdi-sofa-single-outline",
          childRouteNames: [
            "Amenities",
            "Occupied Rooms",
            "Room Categories",
            // "Availability",
          ],
        },
        {
          name: "Cashier",
          route: "Cashier Terminal",
          // route: this.isAdmin
          //   ? "Cashier Terminal"
          //   : { name: "Cashier", params: { id: null } },
          icon: "mdi-cash-register",
          childRouteNames: [],
        },
        ...(this.isAdmin
          ? [
              {
                name: "Users",
                route: "User Management",
                icon: "mdi-account-cog-outline",
                childRouteNames: ["User Management"],
              },
            ]
          : []),
        {
          name: "Reports",
          route: "GuestReports",
          icon: "mdi-file-document",
          childRouteNames: ["GuestReports", "FlightReports", "CashierReports"],
        },
      ];
    },
    isAdmin() {
      return auth.user()?.role === "ADMIN";
    },
    currentUserMeta() {
      const user = auth.user();
      if (!user) return null;

      return {
        fullName: [user.firstName, user.lastName].filter(Boolean).join(" "),
        username: user.username,
      };
    },
  },

  methods: {
    ...mapActions("authentication", ["logout"]),
    ...mapActions("cashier", ["fetchSessions", "changeCashierPassword"]),
    ...mapMutations("cashier", ["SET_CURRENT_CASHIER", "SET_DIALOG"]),

    async handleSubmitPassword(payload) {
      const user = auth.user();
      if (!user) return;

      const success = await this.changeCashierPassword({
        userId: user.userId,
        payload,
      });

      if (success) this.passwordDialog = false;
    },

    async redirect(route) {
      this.activeButton = route.name;
      if (typeof route.route === "object") {
        await this.fetchSessions();
        // const userFullName = `${auth.user().firstName} ${
        //   auth.user().lastName
        // }`;
        const id = this.sessions.find(
          (s) => s.userId === auth.user().userId && s.status === "ACTIVE"
        ).userId;
        route.route.params.id = String(id);
        return this.$router.push(route.route);
      }

      return this.$router.push({ name: route.route });

      // if (route.childRouteNames.length) {
      //   return this.$router.push({ name: route.childRouteNames[0] });
      // }
    },

    isActive: function (route) {
      if (
        route.childRouteNames.includes(this.activeRouteButton) ||
        this.activeRouteButton === route.name
      ) {
        return true;
      }
      return false;
    },

    handleLogout() {
      if (this.isAdmin) return this.triggerLogout();

      const session = this.getSession(auth.user().userId);
      this.SET_CURRENT_CASHIER({ session });

      this.SET_DIALOG({ key: "cashierAuth", value: true });
    },

    async triggerLogout() {
      await this.logout(auth.user().role);
      this.SET_CURRENT_CASHIER();
    },
  },

  mounted() {
    this.activeButton = this.$router.currentRoute.meta.name;
  },
};
</script>

<style scoped>
.active-route {
  font-weight: bold;
}

.xl-padding {
  padding: 0 300px 0 300px;
}
</style>
