<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vy7htushq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vy7htushq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chevron-down-up" {...props}></Icon>
