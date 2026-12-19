<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h1l0x9blh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h1l0x9blh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:receipt" {...props}></Icon>
