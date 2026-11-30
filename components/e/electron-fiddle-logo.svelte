<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z5dzw5cvz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z5dzw5cvz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:electron-fiddle-logo" {...props}></Icon>
