<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xovj4q3oa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xovj4q3oa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:connection" {...props}></Icon>
