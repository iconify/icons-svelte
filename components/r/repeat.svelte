<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nsg93kqph.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nsg93kqph"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:repeat" {...props}></Icon>
