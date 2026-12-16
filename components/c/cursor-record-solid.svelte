<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/apeibybut.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="apeibybut"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:cursor-record-solid" {...props}></Icon>
