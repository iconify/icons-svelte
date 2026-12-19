<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r6n1h-btt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r6n1h-btt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:corner-fat-down-right" {...props}></Icon>
