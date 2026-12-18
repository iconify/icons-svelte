<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nz6rj8ben.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nz6rj8ben"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:paint-brush" {...props}></Icon>
