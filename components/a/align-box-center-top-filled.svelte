<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q09bu0b-m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q09bu0b-m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:align-box-center-top-filled" {...props}></Icon>
