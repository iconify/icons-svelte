<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rydm25bnr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rydm25bnr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-image-plus" {...props}></Icon>
