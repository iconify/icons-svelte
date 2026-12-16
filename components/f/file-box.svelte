<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d2kvgvbvc.css';
import '../../css/g/g9z4r1qvk.css';
import '../../css/c/co2ohitsa.css';
import '../../css/f/fs5xncbhf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="d2kvgvbvc"><path class="g9z4r1qvk"/><path class="co2ohitsa"/><path class="fs5xncbhf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:file-box" {...props}></Icon>
