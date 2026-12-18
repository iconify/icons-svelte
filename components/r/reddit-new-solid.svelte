<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ke-3_7nbd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ke-3_7nbd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:reddit-new-solid" {...props}></Icon>
