<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d4igl70nx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="d4igl70nx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:nomi-wordmark" {...props}></Icon>
