<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a77_92b_h.css';
import '../../css/l/lblthjb5j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a77_92b_h"/><path class="lblthjb5j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:volume-two-duo-solid" {...props}></Icon>
