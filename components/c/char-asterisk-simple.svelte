<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t2k2c0rol.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t2k2c0rol"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-asterisk-simple" {...props}></Icon>
