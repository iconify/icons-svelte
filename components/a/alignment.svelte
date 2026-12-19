<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qexyydbia.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qexyydbia"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:alignment" {...props}></Icon>
