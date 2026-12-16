<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ksx3xi69a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ksx3xi69a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:folder-record-solid" {...props}></Icon>
