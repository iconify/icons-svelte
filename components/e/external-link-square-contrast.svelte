<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y1vbv3zde.css';
import '../../css/x/x_x6996ki.css';
import '../../css/x/x8h_nlmej.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y1vbv3zde"/><path class="x_x6996ki"/><path class="x8h_nlmej"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:external-link-square-contrast" {...props}></Icon>
