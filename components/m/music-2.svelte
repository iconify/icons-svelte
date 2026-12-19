<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gxkuzgb0q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gxkuzgb0q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:music-2" {...props}></Icon>
