<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yqv0ng3cb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yqv0ng3cb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:lightning-2" {...props}></Icon>
