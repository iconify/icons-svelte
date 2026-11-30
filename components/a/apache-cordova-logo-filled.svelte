<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tde4wpbkp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tde4wpbkp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:apache-cordova-logo-filled" {...props}></Icon>
