<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gxm_q6b2j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="gxm_q6b2j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:folder-x-fill" {...props}></Icon>
