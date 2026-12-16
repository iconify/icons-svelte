<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mmtu264um.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mmtu264um"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:elephant-gloss" {...props}></Icon>
