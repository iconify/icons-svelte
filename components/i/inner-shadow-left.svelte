<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i5n-_qbqt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i5n-_qbqt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:inner-shadow-left" {...props}></Icon>
