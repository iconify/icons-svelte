<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yfx17ya3j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yfx17ya3j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:chevrons-to-axis-dashed-horizontal" {...props}></Icon>
