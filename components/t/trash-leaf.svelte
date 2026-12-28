<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oaxcszdxs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oaxcszdxs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:trash-leaf" {...props}></Icon>
