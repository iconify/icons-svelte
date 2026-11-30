<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zeba6abxx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zeba6abxx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:micro-bit-logo-filled" {...props}></Icon>
