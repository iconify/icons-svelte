<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i6brlx6xx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i6brlx6xx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hexo-logo" {...props}></Icon>
