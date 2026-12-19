<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yndwh27jx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yndwh27jx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bitcoin" {...props}></Icon>
