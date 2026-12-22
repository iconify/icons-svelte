<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/or7nb0blf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="or7nb0blf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:circle-dashed" {...props}></Icon>
