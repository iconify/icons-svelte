<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gq4hdwb6b.css';
import '../../css/m/m0ypgzbmq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gq4hdwb6b"/><path class="m0ypgzbmq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:trophy-contrast" {...props}></Icon>
