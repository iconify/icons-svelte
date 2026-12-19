<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o5s42tbqv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o5s42tbqv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:user" {...props}></Icon>
