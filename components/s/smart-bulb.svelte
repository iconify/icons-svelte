<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wqss2v93b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wqss2v93b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:smart-bulb" {...props}></Icon>
