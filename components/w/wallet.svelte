<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k171vibgr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k171vibgr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:wallet" {...props}></Icon>
