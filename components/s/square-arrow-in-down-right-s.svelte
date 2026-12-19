<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/thgh9kqqi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="thgh9kqqi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-arrow-in-down-right-s" {...props}></Icon>
