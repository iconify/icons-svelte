<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l8glvbb9n.css';
import '../../css/q/qg7lz38wy.css';
import '../../css/x/xzhh74tid.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l8glvbb9n wm-k"/><path class="qg7lz38wy wm-k"/><path class="wm-k xzhh74tid"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:worm" {...props}></Icon>
