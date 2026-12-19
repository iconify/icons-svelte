<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zc9q6cbcq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zc9q6cbcq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:squares-overlap-diagonal" {...props}></Icon>
