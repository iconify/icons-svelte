<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cxzuobbya.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cxzuobbya"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:move-diagonal-2" {...props}></Icon>
