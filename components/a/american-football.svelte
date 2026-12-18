<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rdi4pi8jo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rdi4pi8jo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:american-football" {...props}></Icon>
