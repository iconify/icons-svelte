<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jzd6w9bws.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jzd6w9bws"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:wallet-x" {...props}></Icon>
