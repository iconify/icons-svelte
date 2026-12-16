<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d2kvgvbvc.css';
import '../../css/g/g8amycbzp.css';
import '../../css/r/r8cqib_gs.css';
import '../../css/b/bypftobkn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="d2kvgvbvc"><path class="g8amycbzp"/><path class="r8cqib_gs"/><path class="bypftobkn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:message-circle-warning" {...props}></Icon>
