<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z17l45neg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z17l45neg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:arrow-left-solid" {...props}></Icon>
