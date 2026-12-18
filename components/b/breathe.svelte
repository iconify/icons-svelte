<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/de-0ado5j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="de-0ado5j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:breathe" {...props}></Icon>
