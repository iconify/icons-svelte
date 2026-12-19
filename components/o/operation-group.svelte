<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/poic6eqga.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="poic6eqga"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:operation-group" {...props}></Icon>
