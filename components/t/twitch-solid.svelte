<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/devu871go.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="devu871go"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:twitch-solid" {...props}></Icon>
