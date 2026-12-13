<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/ha-re6oxv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ha-re6oxv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:angular-solid" {...props}></Icon>
