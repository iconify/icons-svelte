<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nqe-71bgo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nqe-71bgo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:folder-plus-corner" {...props}></Icon>
