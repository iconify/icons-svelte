<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xji6xrcko.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xji6xrcko"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:kubernetes-logo-filled" {...props}></Icon>
