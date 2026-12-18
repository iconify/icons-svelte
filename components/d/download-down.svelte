<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hnf49cb7x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hnf49cb7x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:download-down" {...props}></Icon>
