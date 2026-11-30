<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/j8_7_znbm.css';
import '../../css/f/ffs26fbkv.css';
import '../../css/t/tmdm8sbvb.css';
import '../../css/g/gl3o38_gx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="j8_7_znbm"/><path class="ffs26fbkv"/><path class="tmdm8sbvb"/><path class="gl3o38_gx"/><path class="j8_7_znbm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:monitor-activity-duotone" {...props}></Icon>
