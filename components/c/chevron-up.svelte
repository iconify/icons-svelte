<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dy34s38km.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dy34s38km"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chevron-up" {...props}></Icon>
