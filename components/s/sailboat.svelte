<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rd53s17yc.css';
import '../../css/m/mhuyvwsfb.css';
import '../../css/f/fi_8f_r8d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rd53s17yc"/><path class="mhuyvwsfb"/><path class="fi_8f_r8d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:sailboat" {...props}></Icon>
