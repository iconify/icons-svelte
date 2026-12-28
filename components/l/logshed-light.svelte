<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/whevad3pn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="whevad3pn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:logshed-light" {...props}></Icon>
