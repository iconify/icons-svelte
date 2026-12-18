<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h38vu66dl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="h38vu66dl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:toggle-on-solid" {...props}></Icon>
