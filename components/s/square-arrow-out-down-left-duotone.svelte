<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hcx8lvngv.css';
import '../../css/y/yjl3e3ymu.css';
import '../../css/j/jmro34w7e.css';
import '../../css/f/fsv7g_bbj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="hcx8lvngv"/><path class="yjl3e3ymu"/><path class="jmro34w7e"/><path class="fsv7g_bbj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:square-arrow-out-down-left-duotone" {...props}></Icon>
