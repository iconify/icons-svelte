<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c4oi93s0b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c4oi93s0b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:expand-arrows-line-vert" {...props}></Icon>
