<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kweeekono.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kweeekono"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:package" {...props}></Icon>
