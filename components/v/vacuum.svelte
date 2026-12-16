<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d2kvgvbvc.css';
import '../../css/h/hj5ss-v3d.css';
import '../../css/r/rcgrhkbvi.css';
import '../../css/v/vz3ulfwan.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="d2kvgvbvc"><path class="hj5ss-v3d"/><path class="rcgrhkbvi"/><path class="vz3ulfwan"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:vacuum" {...props}></Icon>
