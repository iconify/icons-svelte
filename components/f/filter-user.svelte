<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eeiphxpnd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eeiphxpnd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:filter-user" {...props}></Icon>
