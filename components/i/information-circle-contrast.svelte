<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v7ktr6l0a.css';
import '../../css/d/dgjuzrbfh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v7ktr6l0a"/><path class="dgjuzrbfh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:information-circle-contrast" {...props}></Icon>
