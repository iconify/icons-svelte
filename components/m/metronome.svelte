<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v-gms5bff.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v-gms5bff"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:metronome" {...props}></Icon>
