<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vtpy43e_g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vtpy43e_g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:line-start-circle-solid" {...props}></Icon>
