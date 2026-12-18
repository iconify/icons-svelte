<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t_k_g_qdf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t_k_g_qdf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:greater-than" {...props}></Icon>
