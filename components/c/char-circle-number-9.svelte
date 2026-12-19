<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nulmrwp5i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nulmrwp5i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-number-9" {...props}></Icon>
