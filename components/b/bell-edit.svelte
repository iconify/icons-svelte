<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/awre8dbwq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="awre8dbwq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bell-edit" {...props}></Icon>
