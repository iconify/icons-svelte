<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/enaby8bls.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="enaby8bls"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-couple" {...props}></Icon>
