<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/khrurzbcp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="khrurzbcp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:aspect-opposition" {...props}></Icon>
