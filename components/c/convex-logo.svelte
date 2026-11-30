<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/ha_houb5u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ha_houb5u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:convex-logo" {...props}></Icon>
