<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/msku0ccwy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="msku0ccwy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:tram-front-gloss" {...props}></Icon>
