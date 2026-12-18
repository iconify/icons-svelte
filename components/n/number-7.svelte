<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bj0u_x04b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bj0u_x04b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:number-7" {...props}></Icon>
