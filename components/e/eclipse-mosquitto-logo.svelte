<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hg65434hn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hg65434hn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:eclipse-mosquitto-logo" {...props}></Icon>
