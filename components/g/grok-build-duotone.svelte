<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/awuaw4v9e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="awuaw4v9e primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:grok-build-duotone" {...props}></Icon>
