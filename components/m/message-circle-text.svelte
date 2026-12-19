<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qwe8xcb9s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qwe8xcb9s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-text" {...props}></Icon>
