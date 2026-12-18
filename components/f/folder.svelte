<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/azc83fhxj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="azc83fhxj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:folder" {...props}></Icon>
