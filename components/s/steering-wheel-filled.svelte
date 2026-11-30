<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ew_mxbbpo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ew_mxbbpo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:steering-wheel-filled" {...props}></Icon>
