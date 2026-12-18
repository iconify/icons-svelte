<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ezohm7lrf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ezohm7lrf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:cloud-sun" {...props}></Icon>
