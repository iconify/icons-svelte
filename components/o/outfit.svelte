<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nkebwbbhu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nkebwbbhu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:outfit" {...props}></Icon>
