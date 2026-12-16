<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vapz91r3m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="vapz91r3m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg:yadisk" {...props}></Icon>
