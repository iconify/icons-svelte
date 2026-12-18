<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lvyfixbeb.css';
import '../../css/n/nqj0cfj9h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lvyfixbeb"/><path class="nqj0cfj9h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:burger-menu-three-duo-stroke" {...props}></Icon>
