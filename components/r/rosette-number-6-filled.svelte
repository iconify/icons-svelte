<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nio6o1b4m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nio6o1b4m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:rosette-number-6-filled" {...props}></Icon>
