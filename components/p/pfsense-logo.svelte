<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sad7txbdq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sad7txbdq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pfsense-logo" {...props}></Icon>
