<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nngto8dfy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nngto8dfy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:astro" {...props}></Icon>
