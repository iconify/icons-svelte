<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gk7o5gb8r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gk7o5gb8r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:align-horizontal-justify-start-solid" {...props}></Icon>
