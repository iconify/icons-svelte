<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/igmfckdny.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="igmfckdny"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:search-big-solid" {...props}></Icon>
