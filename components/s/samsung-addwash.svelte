<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bl76-ybff.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bl76-ybff"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:samsung-addwash" {...props}></Icon>
