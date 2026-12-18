<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/veh-ltdru.css';
import '../../css/a/a4es7rbsl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="veh-ltdru"/><path class="a4es7rbsl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:heart-contrast" {...props}></Icon>
