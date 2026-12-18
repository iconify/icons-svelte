<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yvz8z9bme.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yvz8z9bme"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:pinterest" {...props}></Icon>
