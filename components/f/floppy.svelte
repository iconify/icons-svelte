<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uy5jfz-8w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uy5jfz-8w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:floppy" {...props}></Icon>
