<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t3cgc3piv.css';
import '../../css/y/yareoqbos.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t3cgc3piv"/><path class="yareoqbos"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:sidebar-menu-contrast" {...props}></Icon>
