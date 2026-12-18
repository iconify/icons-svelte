<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dtiblctjr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dtiblctjr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:move-vertical" {...props}></Icon>
