<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ugpz8-0xb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ugpz8-0xb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:apache-logo" {...props}></Icon>
