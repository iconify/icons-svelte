<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sl80l8brh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sl80l8brh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:formspree-logo-filled" {...props}></Icon>
