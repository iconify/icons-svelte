<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m6v7npb_n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m6v7npb_n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:layers-minus" {...props}></Icon>
