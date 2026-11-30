<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/znsi440oj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="znsi440oj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:android-logo" {...props}></Icon>
