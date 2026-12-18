<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/usf8rvbcr.css';
import '../../css/t/tmgntrbby.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="usf8rvbcr"/><path class="tmgntrbby"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:tv-contrast" {...props}></Icon>
