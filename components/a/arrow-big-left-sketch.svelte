<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/p/p1hy5ojnw.css';
import '../../css/w/wpx2c3m-c.css';
import '../../css/j/j6trv5bwz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="p1hy5ojnw"/><path class="wpx2c3m-c"/><path class="j6trv5bwz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:arrow-big-left-sketch" {...props}></Icon>
