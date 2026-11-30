<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dhym4dbnm.css';
import '../../css/q/qd3efnboj.css';
import '../../css/g/go07ftb5g.css';
import '../../css/g/ges_sxbkl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dhym4dbnm"/><path class="qd3efnboj"/><path class="go07ftb5g"/><path class="ges_sxbkl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:equal-duotone" {...props}></Icon>
