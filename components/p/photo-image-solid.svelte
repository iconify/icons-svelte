<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dle13rbvj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="dle13rbvj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:photo-image-solid" {...props}></Icon>
