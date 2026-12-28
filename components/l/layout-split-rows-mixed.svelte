<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z6uldcccp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<path class="z6uldcccp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="gravity-ui:layout-split-rows-mixed" {...props}></Icon>
