<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sf4t1nbks.css';
import '../../css/f/fm9ptbbxi.css';
import '../../css/x/xyxwm6bdx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sf4t1nbks"/><path class="fm9ptbbxi"/><path class="xyxwm6bdx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:user-octagon" {...props}></Icon>
