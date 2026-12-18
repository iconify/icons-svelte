<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v0aicgbdr.css';
import '../../css/p/p32r-qhzo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v0aicgbdr"/><path class="p32r-qhzo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:download-down-duo-stroke" {...props}></Icon>
