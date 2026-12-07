<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c-jt9b1yh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c-jt9b1yh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:carets-from-axis-dashed-horizontal" {...props}></Icon>
