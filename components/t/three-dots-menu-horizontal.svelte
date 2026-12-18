<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r6_ja7bix.css';
import '../../css/f/fnf0edcfb.css';
import '../../css/v/v96uyobgp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r6_ja7bix"/><path class="fnf0edcfb"/><path class="v96uyobgp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:three-dots-menu-horizontal" {...props}></Icon>
