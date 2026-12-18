<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p5b2pm0an.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p5b2pm0an"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:flag-solid" {...props}></Icon>
