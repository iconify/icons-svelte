<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/emkp88yqt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="emkp88yqt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:app-window-record-solid" {...props}></Icon>
