<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gdq2i_--g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":1252,"height":757.78};
const content = `<path class="gdq2i_--g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg:docker-new" {...props}></Icon>
