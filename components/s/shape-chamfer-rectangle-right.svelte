<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ea9x8rbpa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ea9x8rbpa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-chamfer-rectangle-right" {...props}></Icon>
