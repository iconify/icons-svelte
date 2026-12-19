<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ytwhznbzb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ytwhznbzb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:siren" {...props}></Icon>
