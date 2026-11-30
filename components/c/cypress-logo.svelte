<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pbok92bsq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pbok92bsq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cypress-logo" {...props}></Icon>
