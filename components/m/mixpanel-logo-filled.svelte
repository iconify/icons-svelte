<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wr4-4fbui.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wr4-4fbui"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mixpanel-logo-filled" {...props}></Icon>
