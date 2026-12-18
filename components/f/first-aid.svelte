<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/thdh8-btc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="thdh8-btc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:first-aid" {...props}></Icon>
