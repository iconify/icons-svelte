<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/onzv7itwk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="onzv7itwk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-number-3" {...props}></Icon>
