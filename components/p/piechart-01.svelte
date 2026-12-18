<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z2717uv7r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z2717uv7r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:piechart-01" {...props}></Icon>
