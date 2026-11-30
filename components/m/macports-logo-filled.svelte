<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gtz07l72y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gtz07l72y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:macports-logo-filled" {...props}></Icon>
