<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g3d8azb4x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g3d8azb4x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:cake-slice-gloss" {...props}></Icon>
