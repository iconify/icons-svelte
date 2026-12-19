<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iwdtk-nlu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iwdtk-nlu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:user-map-pin" {...props}></Icon>
