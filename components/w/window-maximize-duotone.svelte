<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/przd95bcb.css';
import '../../css/e/euox_ic8g.css';
import '../../css/f/fpfz_tb8b.css';
import '../../css/k/k0u4n_b6i.css';
import '../../css/c/ciokeibgc.css';
import '../../css/l/lbv6_klku.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="przd95bcb"/><path class="euox_ic8g"/><path class="fpfz_tb8b"/><path class="k0u4n_b6i"/><path class="ciokeibgc"/><path class="lbv6_klku"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:window-maximize-duotone" {...props}></Icon>
