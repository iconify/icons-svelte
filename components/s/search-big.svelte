<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hx48-8efn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hx48-8efn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:search-big" {...props}></Icon>
