<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/ru0_9qa7l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ru0_9qa7l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:strokes" {...props}></Icon>
