<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k-951pbsj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k-951pbsj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:folder" {...props}></Icon>
