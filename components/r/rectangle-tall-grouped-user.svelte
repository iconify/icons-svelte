<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y5bu_8wwr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y5bu_8wwr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-tall-grouped-user" {...props}></Icon>
