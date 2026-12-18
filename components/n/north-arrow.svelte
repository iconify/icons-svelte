<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gn7yckb2n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gn7yckb2n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:north-arrow" {...props}></Icon>
