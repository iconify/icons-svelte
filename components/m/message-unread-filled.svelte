<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rpx2jzbxc.css';
import '../../css/q/qyadnwbel.css';
import '../../css/s/s5eb9p0ha.css';
import '../../css/r/r4kvuacrx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rpx2jzbxc"/><path class="qyadnwbel"/><path class="s5eb9p0ha"/><path class="r4kvuacrx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:message-unread-filled" {...props}></Icon>
