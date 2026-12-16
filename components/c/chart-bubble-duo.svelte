<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/f3_ss3r4x.css';
import '../../css/c/cw36_6mco.css';
import '../../css/f/fule2z54o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="f3_ss3r4x"/><path class="cw36_6mco wm-a"/><path class="fule2z54o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:chart-bubble-duo" {...props}></Icon>
