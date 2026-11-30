<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d74-8rb-n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d74-8rb-n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mixpanel-logo" {...props}></Icon>
