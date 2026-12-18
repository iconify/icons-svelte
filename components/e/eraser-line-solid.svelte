<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/shubhhbkw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="shubhhbkw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:eraser-line-solid" {...props}></Icon>
