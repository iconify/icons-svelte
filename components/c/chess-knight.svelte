<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p5zne6vgw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p5zne6vgw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:chess-knight" {...props}></Icon>
