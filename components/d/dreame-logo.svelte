<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zx7etjbbi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zx7etjbbi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:dreame-logo" {...props}></Icon>
