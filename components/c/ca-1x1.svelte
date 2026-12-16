<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rwzjngtyq.css';
import '../../css/d/davv8thyj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="rwzjngtyq"/><path class="davv8thyj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:ca-1x1" {...props}></Icon>
