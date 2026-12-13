<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zir3ujbxv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="zir3ujbxv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jfrog-ai-security" {...props}></Icon>
