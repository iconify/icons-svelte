<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o17as3buo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<circle class="o17as3buo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:dot" {...props}></Icon>
