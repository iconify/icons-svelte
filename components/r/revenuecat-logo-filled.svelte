<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lyfh_vbdu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lyfh_vbdu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:revenuecat-logo-filled" {...props}></Icon>
