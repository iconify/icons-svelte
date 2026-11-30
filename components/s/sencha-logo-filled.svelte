<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c1r1s24hd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c1r1s24hd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sencha-logo-filled" {...props}></Icon>
