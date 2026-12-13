<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h52xdv6wx.css';
import '../../css/y/ykvuddmeu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="h52xdv6wx"/><path class="ykvuddmeu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:camcorder-off-filled" {...props}></Icon>
