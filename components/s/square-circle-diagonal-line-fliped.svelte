<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vza4grbgq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vza4grbgq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-circle-diagonal-line-fliped" {...props}></Icon>
