<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rr62cmhnm.css';
import '../../css/k/kcp8j2ngq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rr62cmhnm"/><path class="kcp8j2ngq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:facebook-duo-solid" {...props}></Icon>
