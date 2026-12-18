<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h35-u8b3h.css';
import '../../css/s/s196xsb7z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="h35-u8b3h"/><path class="s196xsb7z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:navex" {...props}></Icon>
