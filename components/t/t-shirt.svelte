<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x0cmfcb0b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x0cmfcb0b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:t-shirt" {...props}></Icon>
