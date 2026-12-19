<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ok6evz37v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ok6evz37v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cloud-check" {...props}></Icon>
