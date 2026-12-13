<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dmk0q0j5j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dmk0q0j5j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:messages" {...props}></Icon>
