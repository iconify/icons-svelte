<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ea_0_ubrf.css';
import '../../css/h/hd6apdbdg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ea_0_ubrf"/><path class="hd6apdbdg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:1337x-light" {...props}></Icon>
