<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z004s5bfd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z004s5bfd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-equal" {...props}></Icon>
