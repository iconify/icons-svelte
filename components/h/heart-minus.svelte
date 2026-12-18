<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dnmolbcoo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dnmolbcoo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:heart-minus" {...props}></Icon>
