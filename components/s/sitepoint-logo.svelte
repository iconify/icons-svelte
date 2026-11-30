<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uo95vd_0m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uo95vd_0m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sitepoint-logo" {...props}></Icon>
