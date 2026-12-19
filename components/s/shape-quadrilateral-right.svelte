<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vo4x1obyb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vo4x1obyb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-quadrilateral-right" {...props}></Icon>
