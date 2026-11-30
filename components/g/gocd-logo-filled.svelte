<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t-r1geahg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t-r1geahg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gocd-logo-filled" {...props}></Icon>
