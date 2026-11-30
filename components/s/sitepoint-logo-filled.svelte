<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fnhyn5bak.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fnhyn5bak"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sitepoint-logo-filled" {...props}></Icon>
