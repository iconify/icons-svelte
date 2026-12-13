<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mlh5dr08r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mlh5dr08r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:huggingface-solid" {...props}></Icon>
