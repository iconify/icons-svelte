<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aaga4_c5d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<path class="aaga4_c5d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qlementine-icons:go-from-start-16" {...props}></Icon>
