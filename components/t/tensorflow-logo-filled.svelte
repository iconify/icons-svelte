<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hx_hlqpqt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hx_hlqpqt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:tensorflow-logo-filled" {...props}></Icon>
