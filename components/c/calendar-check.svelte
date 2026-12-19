<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/drag2sbbs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="drag2sbbs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:calendar-check" {...props}></Icon>
