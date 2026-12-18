<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wo-z8e38y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wo-z8e38y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pointer-hand" {...props}></Icon>
