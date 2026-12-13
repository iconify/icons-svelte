<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nrjy3rbqw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nrjy3rbqw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:steam-solid" {...props}></Icon>
