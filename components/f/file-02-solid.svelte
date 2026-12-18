<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dnq47ubis.css';
import '../../css/a/axba0xb3u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dnq47ubis"/><path class="axba0xb3u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:file-02-solid" {...props}></Icon>
