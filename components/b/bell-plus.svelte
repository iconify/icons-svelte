<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ohp7qnb_n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ohp7qnb_n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bell-plus" {...props}></Icon>
