<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ncm68-pah.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ncm68-pah"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:cheese" {...props}></Icon>
