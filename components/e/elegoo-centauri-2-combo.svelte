<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w4t6kpb7k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w4t6kpb7k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:elegoo-centauri-2-combo" {...props}></Icon>
