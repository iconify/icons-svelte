<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pwag4-ebn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pwag4-ebn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:stencil-logo" {...props}></Icon>
