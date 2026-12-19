<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zrzyknb_r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zrzyknb_r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:map-pin-area-simple" {...props}></Icon>
