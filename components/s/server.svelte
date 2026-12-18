<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ahm8lab8d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ahm8lab8d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:server" {...props}></Icon>
