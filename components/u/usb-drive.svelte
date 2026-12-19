<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cgy855b7b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cgy855b7b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:usb-drive" {...props}></Icon>
