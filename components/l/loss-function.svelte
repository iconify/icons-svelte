<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/the-99bsq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="the-99bsq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:loss-function" {...props}></Icon>
