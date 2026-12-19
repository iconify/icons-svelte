<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u5eexusdz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u5eexusdz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:copy-check" {...props}></Icon>
