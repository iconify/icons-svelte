<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vkxn7mwvc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="vkxn7mwvc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:first-aid-solid" {...props}></Icon>
