<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jlsu53bdg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jlsu53bdg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:home-3-bold" {...props}></Icon>
