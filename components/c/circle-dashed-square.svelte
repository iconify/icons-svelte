<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e67rei48y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e67rei48y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dashed-square" {...props}></Icon>
