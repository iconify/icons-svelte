<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lw4sqrbqy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lw4sqrbqy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:folder-edit" {...props}></Icon>
