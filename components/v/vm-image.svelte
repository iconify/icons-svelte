<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vkm2tobld.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vkm2tobld"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:vm-image" {...props}></Icon>
