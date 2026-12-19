<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ooy5qbcrc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ooy5qbcrc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-user-check" {...props}></Icon>
