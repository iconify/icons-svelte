<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u80327bro.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u80327bro"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-cross-line-bottom" {...props}></Icon>
