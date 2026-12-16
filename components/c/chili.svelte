<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rth7w3b1s.css';
import '../../css/o/om4ip0b0n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rth7w3b1s wm-k"/><path class="om4ip0b0n wm-a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:chili" {...props}></Icon>
