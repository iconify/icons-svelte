<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mddhwjbaj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mddhwjbaj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:recoil-logo" {...props}></Icon>
