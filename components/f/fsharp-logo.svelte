<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n-_k4ee4n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n-_k4ee4n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:fsharp-logo" {...props}></Icon>
