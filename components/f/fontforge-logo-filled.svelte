<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pi0fv9bup.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pi0fv9bup"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:fontforge-logo-filled" {...props}></Icon>
