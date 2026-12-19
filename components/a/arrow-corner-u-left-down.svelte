<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iosf374iq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iosf374iq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-corner-u-left-down" {...props}></Icon>
