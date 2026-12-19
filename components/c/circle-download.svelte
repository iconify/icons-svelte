<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tm0wl8bmr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tm0wl8bmr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-download" {...props}></Icon>
