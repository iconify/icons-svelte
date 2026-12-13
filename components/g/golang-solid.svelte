<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k83pjbbah.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k83pjbbah"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:golang-solid" {...props}></Icon>
