<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lk8i81biy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lk8i81biy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:suckless-logo" {...props}></Icon>
