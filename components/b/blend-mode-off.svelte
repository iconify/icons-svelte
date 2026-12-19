<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zca85zbqu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zca85zbqu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:blend-mode-off" {...props}></Icon>
