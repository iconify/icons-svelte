<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/ve1ivbzfd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ve1ivbzfd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:eraser-type-paragraph-character-bold" {...props}></Icon>
