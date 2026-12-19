<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/h/hrmsa1bod.css';
import '../../css/m/mhfgenk3f.css';
import '../../css/b/bs9njobkk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="hrmsa1bod"/><path class="mhfgenk3f"/><path class="bs9njobkk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:twitch" {...props}></Icon>
