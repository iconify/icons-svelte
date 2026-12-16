<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mufy77v5w.css';
import '../../css/t/tdqx9ubjv.css';
import '../../css/y/y22drkbnl.css';
import '../../css/o/o4_x6ebwp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mufy77v5w"/><path class="tdqx9ubjv wm-s"/><path class="y22drkbnl"/><path class="o4_x6ebwp wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:whale-duo" {...props}></Icon>
