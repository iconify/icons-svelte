<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ei2k4dbfm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ei2k4dbfm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:syringe-injection" {...props}></Icon>
