<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v79ezcctc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v79ezcctc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:3-circles-ring-split" {...props}></Icon>
