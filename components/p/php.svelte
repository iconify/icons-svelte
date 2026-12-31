<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k98hn4bha.css';
import '../../css/n/n7oxxi4jo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<rect class="k98hn4bha"/><path class="n7oxxi4jo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:php" {...props}></Icon>
