<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vw4n-ib-h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vw4n-ib-h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:moon-waxing-gibbous" {...props}></Icon>
