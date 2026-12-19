<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zrizqdbae.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zrizqdbae"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:usb-drive-cloud" {...props}></Icon>
