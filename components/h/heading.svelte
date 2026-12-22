<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/x/xdeedftda.css';
import '../../css/n/ncu1y1bvb.css';
import '../../css/r/r47j51b6u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="xdeedftda"/><path class="ncu1y1bvb"/><path class="r47j51b6u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:heading" {...props}></Icon>
