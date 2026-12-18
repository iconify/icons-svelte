<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i5552j0yx.css';
import '../../css/t/tvvyx6pxk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i5552j0yx"/><path class="tvvyx6pxk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:battery-three-cell-contrast" {...props}></Icon>
