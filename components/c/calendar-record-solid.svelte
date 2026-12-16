<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zgo662mkh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zgo662mkh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:calendar-record-solid" {...props}></Icon>
