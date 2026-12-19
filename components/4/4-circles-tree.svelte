<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sx2v0q2iu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sx2v0q2iu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:4-circles-tree" {...props}></Icon>
