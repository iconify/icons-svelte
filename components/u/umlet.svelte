<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uj9kqub1y.css';
import '../../css/r/r4sbomyry.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<circle class="uj9kqub1y"/><path class="r4sbomyry"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="material-icon-theme:umlet" {...props}></Icon>
