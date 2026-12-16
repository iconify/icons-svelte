<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sytkix0qk.css';
import '../../css/g/g--07ubut.css';
import '../../css/t/trd0ljbdc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sytkix0qk wm-k"/><path class="g--07ubut wm-k"/><path class="trd0ljbdc wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:banana" {...props}></Icon>
