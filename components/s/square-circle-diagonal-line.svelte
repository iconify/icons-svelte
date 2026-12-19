<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z5zundz0g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z5zundz0g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-circle-diagonal-line" {...props}></Icon>
