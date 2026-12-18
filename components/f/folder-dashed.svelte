<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zbva9k2cv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zbva9k2cv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:folder-dashed" {...props}></Icon>
