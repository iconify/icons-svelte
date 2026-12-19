<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ylumm9bma.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ylumm9bma"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-square-l" {...props}></Icon>
