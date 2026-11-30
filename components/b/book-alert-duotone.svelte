<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/oaqm0ub5a.css';
import '../../css/c/cg_f7zb2j.css';
import '../../css/u/u0f6w1z_e.css';
import '../../css/o/ot8yzyb7e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="oaqm0ub5a"/><path class="cg_f7zb2j"/><path class="u0f6w1z_e"/><path class="ot8yzyb7e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:book-alert-duotone" {...props}></Icon>
