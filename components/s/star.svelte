<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t6d7ptsal.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t6d7ptsal"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:star" {...props}></Icon>
