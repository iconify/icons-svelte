<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p5twhpbek.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p5twhpbek"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:dashboard-9" {...props}></Icon>
