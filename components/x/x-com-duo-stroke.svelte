<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hqz1ibc7a.css';
import '../../css/z/zi3trdbib.css';
import '../../css/c/c5iyckfjd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="hqz1ibc7a"/><path class="zi3trdbib"/><path class="c5iyckfjd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:x-com-duo-stroke" {...props}></Icon>
