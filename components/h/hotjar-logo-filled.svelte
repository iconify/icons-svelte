<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/ti1d9jbum.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ti1d9jbum"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hotjar-logo-filled" {...props}></Icon>
