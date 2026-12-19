<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fb5yjhbou.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fb5yjhbou"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-pie-5" {...props}></Icon>
