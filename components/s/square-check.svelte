<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a0q2hsb6j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a0q2hsb6j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-check" {...props}></Icon>
