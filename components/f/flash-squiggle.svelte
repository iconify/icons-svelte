<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i2f0-actj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i2f0-actj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:flash-squiggle" {...props}></Icon>
