<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b8zwt9lly.css';
import '../../css/o/oy4xfud3b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b8zwt9lly"/><path class="oy4xfud3b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:download-down-solid" {...props}></Icon>
