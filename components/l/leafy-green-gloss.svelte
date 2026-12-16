<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v9oldy6uq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v9oldy6uq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:leafy-green-gloss" {...props}></Icon>
