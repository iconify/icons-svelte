<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ehsgnwsct.css';
import '../../css/y/y23_cvtif.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ehsgnwsct"/><path class="y23_cvtif"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:folder-input-filled" {...props}></Icon>
