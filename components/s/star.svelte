<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wyf158bmi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wyf158bmi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:star" {...props}></Icon>
