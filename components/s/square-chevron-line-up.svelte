<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j4c-t08gu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j4c-t08gu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chevron-line-up" {...props}></Icon>
