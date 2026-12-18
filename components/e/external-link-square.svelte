<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z2424abzr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z2424abzr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:external-link-square" {...props}></Icon>
