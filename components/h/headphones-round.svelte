<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z65yiob5r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z65yiob5r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:headphones-round" {...props}></Icon>
