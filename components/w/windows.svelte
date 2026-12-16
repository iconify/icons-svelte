<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lzpf_xbox.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lzpf_xbox"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:windows" {...props}></Icon>
