<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pdl_3987i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pdl_3987i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:paperclip" {...props}></Icon>
