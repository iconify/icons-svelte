<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lvavbtbfs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lvavbtbfs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dashed-arrow-down-right" {...props}></Icon>
