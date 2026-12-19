<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hpo_ftyzs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hpo_ftyzs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:recycle-square-pound" {...props}></Icon>
