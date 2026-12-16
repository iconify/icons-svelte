<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/za_gk-b1x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="za_gk-b1x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:trending-up-down-solid" {...props}></Icon>
