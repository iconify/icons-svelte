<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mar492tku.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mar492tku"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:serpapi" {...props}></Icon>
