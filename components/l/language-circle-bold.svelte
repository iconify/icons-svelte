<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fvq2wmkfu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fvq2wmkfu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:language-circle-bold" {...props}></Icon>
