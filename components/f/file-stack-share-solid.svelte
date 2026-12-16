<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qsf35obzz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qsf35obzz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:file-stack-share-solid" {...props}></Icon>
