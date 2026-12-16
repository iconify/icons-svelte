<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m6r90gbms.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m6r90gbms"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:echo-gen-2" {...props}></Icon>
