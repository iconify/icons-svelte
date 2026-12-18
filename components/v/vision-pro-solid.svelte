<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g5w6v93pi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g5w6v93pi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:vision-pro-solid" {...props}></Icon>
