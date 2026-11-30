<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vn_6i3k5b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vn_6i3k5b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:haskell-logo-filled" {...props}></Icon>
