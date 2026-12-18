<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o51bexspx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o51bexspx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:symbol-property" {...props}></Icon>
