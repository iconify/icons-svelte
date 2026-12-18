<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/klfgjtrik.css';
import '../../css/k/kk5le_bns.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="klfgjtrik"/><path class="kk5le_bns"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:bookmark-contrast" {...props}></Icon>
