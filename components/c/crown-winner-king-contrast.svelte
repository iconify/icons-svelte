<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ygzg-r4zz.css';
import '../../css/u/uz50y2bke.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ygzg-r4zz"/><path class="uz50y2bke"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:crown-winner-king-contrast" {...props}></Icon>
