<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jr3amc6qe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jr3amc6qe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:server-shield" {...props}></Icon>
