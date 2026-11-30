<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/he1nkukhk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="he1nkukhk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:location-arrow" {...props}></Icon>
