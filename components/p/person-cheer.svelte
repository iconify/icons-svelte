<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nf72io36v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nf72io36v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:person-cheer" {...props}></Icon>
