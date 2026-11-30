<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bdf6p046i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bdf6p046i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:arch-linux-logo" {...props}></Icon>
