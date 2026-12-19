<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tw-zpmbon.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tw-zpmbon"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-diagonal-line" {...props}></Icon>
