<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lxy-8yz_m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lxy-8yz_m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:recycle-square-to-square-2" {...props}></Icon>
