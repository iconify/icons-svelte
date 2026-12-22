<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zfpe-xr-p.css';
import '../../css/j/jpq709bzp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zfpe-xr-p"/><path class="jpq709bzp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:shield-arrow-right-enter-filled" {...props}></Icon>
