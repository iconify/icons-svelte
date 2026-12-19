<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pb5j6-bgl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pb5j6-bgl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-arrow-down-left" {...props}></Icon>
