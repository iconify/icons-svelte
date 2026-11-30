<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jjnm8c4se.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jjnm8c4se"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:figma-logo" {...props}></Icon>
