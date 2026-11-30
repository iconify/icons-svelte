<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yjuq4-bja.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yjuq4-bja"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:omega" {...props}></Icon>
